<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fpn4v_b1x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fpn4v_b1x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:asciidoctor-logo" {...props}></Icon>

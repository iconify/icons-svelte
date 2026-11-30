<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ubg4sd-lw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ubg4sd-lw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:graphite-logo" {...props}></Icon>

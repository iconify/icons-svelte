<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z2g1klu_a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z2g1klu_a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:tag-dot-text" {...props}></Icon>

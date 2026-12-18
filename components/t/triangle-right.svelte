<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cw6afcc2r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cw6afcc2r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:triangle-right" {...props}></Icon>

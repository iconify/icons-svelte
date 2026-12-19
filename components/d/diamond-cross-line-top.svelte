<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fm2f1lnqk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fm2f1lnqk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diamond-cross-line-top" {...props}></Icon>

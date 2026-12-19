<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ag-6m8z8j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ag-6m8z8j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-left-outline" {...props}></Icon>

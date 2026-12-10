<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zh4ftcc0o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="zh4ftcc0o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:file-pencil" {...props}></Icon>

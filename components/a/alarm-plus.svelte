<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/arods7bup.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="arods7bup"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:alarm-plus" {...props}></Icon>

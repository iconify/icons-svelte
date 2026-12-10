<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p2rc6rbjk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="p2rc6rbjk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:alarm-plus-fill" {...props}></Icon>

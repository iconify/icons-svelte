<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bpg8nhuer.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="bpg8nhuer"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:regex-thin" {...props}></Icon>

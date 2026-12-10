<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j0rd0hz_f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="j0rd0hz_f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:alarm-slash-thin" {...props}></Icon>

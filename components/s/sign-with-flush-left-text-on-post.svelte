<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hgu33rbzq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="hgu33rbzq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:sign-with-flush-left-text-on-post" {...props}></Icon>

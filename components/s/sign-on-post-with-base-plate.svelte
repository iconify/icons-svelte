<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qklhygwwc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="qklhygwwc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:sign-on-post-with-base-plate" {...props}></Icon>

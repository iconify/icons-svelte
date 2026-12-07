<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dqopt0bzb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="dqopt0bzb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:sign-with-justified-text-on-post-with-base-plate" {...props}></Icon>

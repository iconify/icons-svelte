<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yc7w1ibog.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="yc7w1ibog"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jfrog-advanced-security-dark" {...props}></Icon>

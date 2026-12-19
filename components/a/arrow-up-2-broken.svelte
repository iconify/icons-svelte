<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qvkpydbyk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qvkpydbyk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-up-2-broken" {...props}></Icon>

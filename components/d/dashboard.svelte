<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fei0_xwgo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fei0_xwgo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:dashboard" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l64i31qcc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l64i31qcc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-arrow-in-center-up" {...props}></Icon>

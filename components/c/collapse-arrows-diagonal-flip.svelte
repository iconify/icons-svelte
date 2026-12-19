<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ku-c55bxu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ku-c55bxu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:collapse-arrows-diagonal-flip" {...props}></Icon>

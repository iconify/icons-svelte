<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/syodxpb3j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="syodxpb3j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:lock-line" {...props}></Icon>

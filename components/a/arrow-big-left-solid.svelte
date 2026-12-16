<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/etcqe145b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="etcqe145b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:arrow-big-left-solid" {...props}></Icon>

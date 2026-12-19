<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t6lkj8dor.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t6lkj8dor"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:network-card" {...props}></Icon>

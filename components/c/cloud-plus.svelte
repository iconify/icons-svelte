<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qj56ynexq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qj56ynexq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cloud-plus" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gl0bhcc_q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gl0bhcc_q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-gantt-fat-no-axes" {...props}></Icon>

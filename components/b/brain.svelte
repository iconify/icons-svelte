<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t3cx2giob.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t3cx2giob"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:brain" {...props}></Icon>

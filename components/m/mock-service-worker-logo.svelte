<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tehclcbji.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tehclcbji"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mock-service-worker-logo" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mz-mxt0ip.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mz-mxt0ip"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:enterprise-service" {...props}></Icon>

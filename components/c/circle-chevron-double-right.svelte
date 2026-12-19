<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t_35z0_mq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t_35z0_mq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-chevron-double-right" {...props}></Icon>

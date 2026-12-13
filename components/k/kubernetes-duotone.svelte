<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kg2njmb_q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kg2njmb_q primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:kubernetes-duotone" {...props}></Icon>

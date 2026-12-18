<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kiu1bcvll.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kiu1bcvll"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:copy-2" {...props}></Icon>

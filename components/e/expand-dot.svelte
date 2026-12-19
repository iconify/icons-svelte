<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ues1nexzi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ues1nexzi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:expand-dot" {...props}></Icon>

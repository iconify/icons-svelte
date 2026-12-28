<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sante91hc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sante91hc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:shrub" {...props}></Icon>

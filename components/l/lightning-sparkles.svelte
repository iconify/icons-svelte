<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/azfg48bhj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="azfg48bhj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:lightning-sparkles" {...props}></Icon>

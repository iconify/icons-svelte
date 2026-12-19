<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lkzc22bgv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lkzc22bgv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-tall-stacked-2" {...props}></Icon>

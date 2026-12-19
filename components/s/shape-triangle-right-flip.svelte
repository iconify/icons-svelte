<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lj8a1sbvs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lj8a1sbvs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-triangle-right-flip" {...props}></Icon>

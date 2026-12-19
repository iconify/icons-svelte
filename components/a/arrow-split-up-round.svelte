<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sg0d1gbeq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sg0d1gbeq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-split-up-round" {...props}></Icon>

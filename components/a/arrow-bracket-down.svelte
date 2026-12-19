<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wdh1h3b9w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wdh1h3b9w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-bracket-down" {...props}></Icon>

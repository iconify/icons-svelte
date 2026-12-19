<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ynccn7j-l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ynccn7j-l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bezier-elastic" {...props}></Icon>

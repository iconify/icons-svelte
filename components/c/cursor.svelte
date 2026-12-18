<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xik_ni-9n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xik_ni-9n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:cursor" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jr9okmbej.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jr9okmbej"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:dashboard-7" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x62z0jixv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x62z0jixv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-kanban" {...props}></Icon>

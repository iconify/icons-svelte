<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/st1dttbey.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="st1dttbey"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-hide-corner" {...props}></Icon>

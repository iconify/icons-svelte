<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jka419bqu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jka419bqu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:heart-health-plus-s" {...props}></Icon>

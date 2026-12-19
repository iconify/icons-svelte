<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/usi7p7jmo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="usi7p7jmo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:box-open-arrow-left" {...props}></Icon>

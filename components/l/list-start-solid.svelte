<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/epaju5bbr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="epaju5bbr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:list-start-solid" {...props}></Icon>

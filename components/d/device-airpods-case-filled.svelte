<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z44rpzt_r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z44rpzt_r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:device-airpods-case-filled" {...props}></Icon>

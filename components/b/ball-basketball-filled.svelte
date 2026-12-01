<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yvezzxbbi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yvezzxbbi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:ball-basketball-filled" {...props}></Icon>

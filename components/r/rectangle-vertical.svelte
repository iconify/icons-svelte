<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ylan_abie.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ylan_abie"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:rectangle-vertical" {...props}></Icon>

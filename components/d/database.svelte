<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yam-ag1vo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yam-ag1vo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:database" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yiuzacc0g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yiuzacc0g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-music" {...props}></Icon>

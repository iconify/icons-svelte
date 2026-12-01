<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zk-u-ukwn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zk-u-ukwn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:user-square-filled" {...props}></Icon>

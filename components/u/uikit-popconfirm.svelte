<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x4p6sdbkw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x4p6sdbkw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:uikit-popconfirm" {...props}></Icon>

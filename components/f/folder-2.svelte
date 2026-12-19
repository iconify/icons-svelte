<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wemdexbeh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wemdexbeh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-2" {...props}></Icon>

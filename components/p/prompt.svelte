<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zk5kcfjpt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zk5kcfjpt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:prompt" {...props}></Icon>

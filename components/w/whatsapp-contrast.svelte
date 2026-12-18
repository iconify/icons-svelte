<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zr9u7brqm.css';
import '../../css/a/a8t35zeeh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zr9u7brqm"/><path class="a8t35zeeh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:whatsapp-contrast" {...props}></Icon>

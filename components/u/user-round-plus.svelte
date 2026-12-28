<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xw7og7b1c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xw7og7b1c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:user-round-plus" {...props}></Icon>

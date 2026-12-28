<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b7ej8f9bt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b7ej8f9bt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:robot-arm" {...props}></Icon>

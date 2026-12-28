<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/np7er2d7v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="np7er2d7v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:rabbit" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jjdq9w-gt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jjdq9w-gt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:wind" {...props}></Icon>

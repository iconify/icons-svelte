<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t6a3n07uu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t6a3n07uu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:box-archive" {...props}></Icon>

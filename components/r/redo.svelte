<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jn2-2fttm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jn2-2fttm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:redo" {...props}></Icon>

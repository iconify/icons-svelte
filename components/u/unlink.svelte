<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j48ev9zfi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j48ev9zfi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:unlink" {...props}></Icon>

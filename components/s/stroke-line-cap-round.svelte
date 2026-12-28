<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bdlzf8c0z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bdlzf8c0z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:stroke-line-cap-round" {...props}></Icon>

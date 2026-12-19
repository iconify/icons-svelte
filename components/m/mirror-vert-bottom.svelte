<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o4gfod9wf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o4gfod9wf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mirror-vert-bottom" {...props}></Icon>

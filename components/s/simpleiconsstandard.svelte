<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a2-s-8gsp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a2-s-8gsp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="simple-icons:simpleiconsstandard" {...props}></Icon>

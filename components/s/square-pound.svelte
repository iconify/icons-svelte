<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b8k5ae71v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b8k5ae71v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-pound" {...props}></Icon>

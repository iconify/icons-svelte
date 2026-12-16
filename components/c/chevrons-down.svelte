<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lk1u_1ayf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lk1u_1ayf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:chevrons-down" {...props}></Icon>

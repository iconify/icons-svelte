<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bsy4q_7jk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bsy4q_7jk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:carets-to-axis-horizontal" {...props}></Icon>

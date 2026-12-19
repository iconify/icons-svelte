<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qj4q8bgof.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qj4q8bgof"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:lightbulb" {...props}></Icon>

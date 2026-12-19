<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qn810ibsv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qn810ibsv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:waves-horiz" {...props}></Icon>

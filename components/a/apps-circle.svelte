<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qv8smhbqx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qv8smhbqx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:apps-circle" {...props}></Icon>

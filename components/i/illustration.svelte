<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qog2-zbdd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qog2-zbdd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:illustration" {...props}></Icon>

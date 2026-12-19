<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ecn4i8xjl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ecn4i8xjl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:migration-service" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g83cawrze.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g83cawrze"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:boolean-outline" {...props}></Icon>

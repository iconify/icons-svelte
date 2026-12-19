<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ypi2gpr0u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ypi2gpr0u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chef-hat" {...props}></Icon>

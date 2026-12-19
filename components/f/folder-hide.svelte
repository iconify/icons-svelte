<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hzu7g4ioc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hzu7g4ioc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-hide" {...props}></Icon>

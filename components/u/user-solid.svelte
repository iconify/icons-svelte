<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bjc63sbbc.css';
import '../../css/f/fw1grebac.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bjc63sbbc"/><path class="fw1grebac"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:user-solid" {...props}></Icon>

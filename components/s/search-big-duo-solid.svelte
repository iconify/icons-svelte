<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r4qg4-hck.css';
import '../../css/a/amwsk3_we.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r4qg4-hck"/><path class="amwsk3_we"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:search-big-duo-solid" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jmgj01bdj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jmgj01bdj primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:vue-duotone" {...props}></Icon>

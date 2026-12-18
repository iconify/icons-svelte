<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c7he-vw5g.css';
import '../../css/j/j09l09cyl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c7he-vw5g"/><path class="j09l09cyl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:arrow-right-duo-solid" {...props}></Icon>

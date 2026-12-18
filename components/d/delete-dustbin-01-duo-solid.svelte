<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/ry9id9a-l.css';
import '../../css/o/oit9lybpd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ry9id9a-l"/><path class="oit9lybpd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:delete-dustbin-01-duo-solid" {...props}></Icon>

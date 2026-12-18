<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cgtvh035g.css';
import '../../css/e/eg7ppcbbz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cgtvh035g"/><path class="eg7ppcbbz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:download-bar-down-duo-stroke" {...props}></Icon>

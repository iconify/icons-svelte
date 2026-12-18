<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v0aicgbdr.css';
import '../../css/f/f77y7if9l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v0aicgbdr"/><path class="f77y7if9l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:upload-up-duo-stroke" {...props}></Icon>

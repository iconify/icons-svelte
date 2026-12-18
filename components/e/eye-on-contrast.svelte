<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o8jb8fbye.css';
import '../../css/i/iiqe6rb0r.css';
import '../../css/l/losky_bho.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o8jb8fbye"/><path class="iiqe6rb0r"/><path class="losky_bho"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:eye-on-contrast" {...props}></Icon>

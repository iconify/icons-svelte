<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/os3go6osg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="os3go6osg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:text-underline-bold" {...props}></Icon>

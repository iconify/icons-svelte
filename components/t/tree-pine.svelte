<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ofxpv8bhz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ofxpv8bhz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:tree-pine" {...props}></Icon>

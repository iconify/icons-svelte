<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/x/xvqz3mbzl.css';
import '../../css/f/fsy3xcpld.css';
import '../../css/j/j81f0nbeb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="xvqz3mbzl"/><path class="fsy3xcpld"/><path class="j81f0nbeb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:circle-arrow-up" {...props}></Icon>

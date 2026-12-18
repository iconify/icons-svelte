<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipq1z-bjh.css';
import '../../css/g/gj1hex0jf.css';
import '../../css/g/goyhbhboa.css';
import '../../css/c/c2lv61b_i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="gj1hex0jf"/><path class="goyhbhboa"/><path class="c2lv61b_i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:home-2" {...props}></Icon>

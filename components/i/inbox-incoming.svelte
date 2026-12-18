<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipq1z-bjh.css';
import '../../css/o/o2h3yn8gr.css';
import '../../css/k/kzyu_oklv.css';
import '../../css/j/jywbhhbfc.css';
import '../../css/f/fd3c50b6m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="o2h3yn8gr"/><path class="kzyu_oklv"/><path class="jywbhhbfc"/><path class="fd3c50b6m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:inbox-incoming" {...props}></Icon>

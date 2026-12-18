<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/i/i6l1k9bux.css';
import '../../css/v/v1o7pvi8a.css';
import '../../css/q/qtrschbsc.css';
import '../../css/u/uk8uwjbvs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="i6l1k9bux"/><path class="v1o7pvi8a"/><path class="qtrschbsc"/><path class="uk8uwjbvs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:earbuds" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rmddqvbyy.css';
import '../../css/q/qtc95p2bs.css';
import '../../css/q/qmkby-z3f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="rmddqvbyy"/><path class="qtc95p2bs"/><path class="qmkby-z3f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:sonarqubeforide-wordmark" {...props}></Icon>

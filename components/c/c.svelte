<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ox8uisbsn.css';
import '../../css/k/kjmu-8fco.css';
import '../../css/e/ekgdajb4i.css';
import '../../css/g/gyabhcxbi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="ox8uisbsn"/><path class="kjmu-8fco"/><path class="ekgdajb4i"/><path class="gyabhcxbi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:c" {...props}></Icon>

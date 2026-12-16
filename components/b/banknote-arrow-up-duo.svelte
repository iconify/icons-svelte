<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/x9wkk-obs.css';
import '../../css/d/dh8zkabxn.css';
import '../../css/s/svkbafq6a.css';
import '../../css/a/ak3f9-bfo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="x9wkk-obs"/><path class="dh8zkabxn wm-s"/><path class="svkbafq6a"/><path class="ak3f9-bfo wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:banknote-arrow-up-duo" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h01tyzbfu.css';
import '../../css/l/l90ui-b8s.css';
import '../../css/o/o-xf1kbxa.css';
import '../../css/l/l5hci9f1o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="h01tyzbfu"><path class="l90ui-b8s"/><path class="o-xf1kbxa"/><path class="l5hci9f1o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:question-circle" {...props}></Icon>

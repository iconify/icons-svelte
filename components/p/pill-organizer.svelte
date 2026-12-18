<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/h_6yerdir.css';
import '../../css/r/rzyzgqcqn.css';
import '../../css/v/va-feogcq.css';
import '../../css/h/hzts-rb0q.css';
import '../../css/g/gvsr50b4w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="h_6yerdir"/><circle class="rzyzgqcqn"/><path class="va-feogcq"/><circle class="hzts-rb0q"/><path class="gvsr50b4w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pill-organizer" {...props}></Icon>

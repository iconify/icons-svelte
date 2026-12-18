<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dza1onb6k.css';
import '../../css/f/fbzbx5b5u.css';
import '../../css/p/p02u2yb7l.css';
import '../../css/t/ta51-lbrn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dza1onb6k"/><path class="fbzbx5b5u"/><path class="p02u2yb7l"/><path class="ta51-lbrn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:cloud-snow" {...props}></Icon>

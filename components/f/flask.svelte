<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/c6azr1hrp.css';
import '../../css/a/a-q245b5i.css';
import '../../css/o/orpepqb6l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c6azr1hrp"/><path class="a-q245b5i"/><path class="orpepqb6l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:flask" {...props}></Icon>

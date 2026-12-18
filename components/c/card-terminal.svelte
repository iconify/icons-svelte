<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/mseuoac8y.css';
import '../../css/q/qltculb6n.css';
import '../../css/r/rw7f0tb2o.css';
import '../../css/l/lpzos_bpj.css';
import '../../css/a/a0qqsy89r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mseuoac8y"/><path class="qltculb6n"/><path class="rw7f0tb2o"/><path class="lpzos_bpj"/><path class="a0qqsy89r"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:card-terminal" {...props}></Icon>

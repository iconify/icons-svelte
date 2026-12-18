<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/ek7gzfbkj.css';
import '../../css/o/o2s5kob4z.css';
import '../../css/q/q5ru5pt6u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ek7gzfbkj"/><path class="o2s5kob4z"/><line x1="12" x2="12" y1="18" y2="12.5"/><path class="q5ru5pt6u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:archive-restore" {...props}></Icon>

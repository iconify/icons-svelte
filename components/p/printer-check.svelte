<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/v8ygtebvl.css';
import '../../css/q/ql9w4rbqj.css';
import '../../css/t/t9-sbi01c.css';
import '../../css/n/ny1ap76hj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="v8ygtebvl"/><path class="ql9w4rbqj"/><path class="t9-sbi01c"/><path class="ny1ap76hj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:printer-check" {...props}></Icon>

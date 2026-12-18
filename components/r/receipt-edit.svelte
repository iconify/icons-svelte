<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/t-007b-3c.css';
import '../../css/m/mmkvfr0jv.css';
import '../../css/q/qlrij29di.css';
import '../../css/v/v4apigl1r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="t-007b-3c"/><path class="mmkvfr0jv"/><path class="qlrij29di"/><path class="v4apigl1r"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:receipt-edit" {...props}></Icon>

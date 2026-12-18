<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/v/vcbykshbt.css';
import '../../css/f/f_kxisbsf.css';
import '../../css/l/l21m9hbui.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="vcbykshbt"/><path class="f_kxisbsf"/><path class="l21m9hbui"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:mail-star" {...props}></Icon>

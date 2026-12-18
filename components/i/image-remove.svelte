<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/v0kngxu5a.css';
import '../../css/i/i2z-kkbdz.css';
import '../../css/e/ecpe1bcwc.css';
import '../../css/g/gg6p47cov.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="v0kngxu5a"/><path class="i2z-kkbdz"/><path class="ecpe1bcwc"/><path class="gg6p47cov"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:image-remove" {...props}></Icon>

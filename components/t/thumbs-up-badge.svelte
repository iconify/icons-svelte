<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/o/olslx7bzy.css';
import '../../css/m/mzcrdq5lp.css';
import '../../css/k/ke_5obtnu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="olslx7bzy"/><path class="mzcrdq5lp"/><path class="ke_5obtnu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:thumbs-up-badge" {...props}></Icon>

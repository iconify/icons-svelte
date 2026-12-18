<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h01tyzbfu.css';
import '../../css/e/et9z8882d.css';
import '../../css/v/vpop23dbh.css';
import '../../css/n/nq9rllpyv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="h01tyzbfu"><path class="et9z8882d"/><path class="vpop23dbh"/><path class="nq9rllpyv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:warning" {...props}></Icon>
